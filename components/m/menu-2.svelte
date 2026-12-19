<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dv3s95bmm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dv3s95bmm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-2" {...props}></Icon>
