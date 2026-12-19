<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sbs_rgbhs.css';
import '../../css/n/ngw_1yxcx.css';
import '../../css/d/d9fpbgyjb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="sbs_rgbhs"/><path class="ngw_1yxcx"/><path class="d9fpbgyjb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:etcd-wordmark" {...props}></Icon>
