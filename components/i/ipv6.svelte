<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wjcy3ccdd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wjcy3ccdd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ipv6" {...props}></Icon>
