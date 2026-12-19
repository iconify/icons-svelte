<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ufhlr_62i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ufhlr_62i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:advert-off" {...props}></Icon>
