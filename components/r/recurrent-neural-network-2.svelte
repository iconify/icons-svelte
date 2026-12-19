<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gtn9wn-3v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gtn9wn-3v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:recurrent-neural-network-2" {...props}></Icon>
