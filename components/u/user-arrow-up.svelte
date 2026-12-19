<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zzk15ib2o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zzk15ib2o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-arrow-up" {...props}></Icon>
