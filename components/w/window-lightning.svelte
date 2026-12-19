<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mbg_bydbe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mbg_bydbe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-lightning" {...props}></Icon>
