<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m-ssgmv-x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m-ssgmv-x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-6" {...props}></Icon>
