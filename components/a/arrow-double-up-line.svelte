<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hy5uc2niv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hy5uc2niv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-double-up-line" {...props}></Icon>
