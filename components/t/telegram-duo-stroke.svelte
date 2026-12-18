<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g61__n7ju.css';
import '../../css/x/xr_6pdz5x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g61__n7ju"/><path class="xr_6pdz5x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:telegram-duo-stroke" {...props}></Icon>
