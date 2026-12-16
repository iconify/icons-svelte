<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hqkg_6btq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hqkg_6btq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:barcode" {...props}></Icon>
