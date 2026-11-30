<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ffg-0yn9a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ffg-0yn9a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rectangle-horizontal" {...props}></Icon>
