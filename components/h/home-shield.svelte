<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w8l_9vbtk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w8l_9vbtk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-shield" {...props}></Icon>
