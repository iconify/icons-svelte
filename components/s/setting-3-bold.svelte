<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/ju7wpsb0o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ju7wpsb0o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:setting-3-bold" {...props}></Icon>
