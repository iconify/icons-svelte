<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/ma_gsjfsj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ma_gsjfsj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:phone-arrow-down-left" {...props}></Icon>
