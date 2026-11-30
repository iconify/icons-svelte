<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eqjebsbty.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eqjebsbty"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:atlassian-logo" {...props}></Icon>
