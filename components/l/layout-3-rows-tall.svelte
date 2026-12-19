<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zuc5iqmcy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zuc5iqmcy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-3-rows-tall" {...props}></Icon>
