<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dqi21bcuk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dqi21bcuk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brackets-audio" {...props}></Icon>
