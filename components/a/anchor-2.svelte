<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tpw4dobbn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tpw4dobbn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:anchor-2" {...props}></Icon>
