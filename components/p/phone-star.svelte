<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xjz_yubub.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xjz_yubub"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:phone-star" {...props}></Icon>
