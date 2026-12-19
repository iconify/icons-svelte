<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fxmdik31b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fxmdik31b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-freeze-to-column" {...props}></Icon>
