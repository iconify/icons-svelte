<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w_zjnx71a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w_zjnx71a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-pencil" {...props}></Icon>
