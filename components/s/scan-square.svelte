<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/stsqfp4nz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="stsqfp4nz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:scan-square" {...props}></Icon>
