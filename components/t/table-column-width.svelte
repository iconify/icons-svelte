<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lj3_-ob_d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lj3_-ob_d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-column-width" {...props}></Icon>
