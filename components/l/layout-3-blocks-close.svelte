<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wrlthobkv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wrlthobkv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-3-blocks-close" {...props}></Icon>
