<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jkpkpy6dx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jkpkpy6dx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:radix-ui-logo-filled" {...props}></Icon>
