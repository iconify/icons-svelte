<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gktrfcbop.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gktrfcbop"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:2-ellipses-2" {...props}></Icon>
