<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ulkm2vb0o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ulkm2vb0o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-arrow-up-center-corner" {...props}></Icon>
