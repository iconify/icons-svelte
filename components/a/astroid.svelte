<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e2du9_bzc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e2du9_bzc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:astroid" {...props}></Icon>
