<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zsjh08bsk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zsjh08bsk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-2-rows-bottom" {...props}></Icon>
