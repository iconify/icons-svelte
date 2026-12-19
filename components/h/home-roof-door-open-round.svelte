<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xc6ic5r5v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xc6ic5r5v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-roof-door-open-round" {...props}></Icon>
