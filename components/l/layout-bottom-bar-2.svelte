<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xsfgmmbno.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xsfgmmbno"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-bottom-bar-2" {...props}></Icon>
