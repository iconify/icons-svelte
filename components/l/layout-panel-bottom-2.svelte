<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gply5dbma.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gply5dbma"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-panel-bottom-2" {...props}></Icon>
