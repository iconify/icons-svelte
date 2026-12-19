<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hkn08n7or.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hkn08n7or"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:maintenance" {...props}></Icon>
