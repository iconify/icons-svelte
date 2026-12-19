<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dbn7l0bus.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dbn7l0bus"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-row-settings" {...props}></Icon>
