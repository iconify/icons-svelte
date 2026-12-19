<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/om0awabzx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="om0awabzx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-2" {...props}></Icon>
