<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n4xf_gsse.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n4xf_gsse"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-share-simple" {...props}></Icon>
