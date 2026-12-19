<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hk8mpbf7g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hk8mpbf7g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bell-2-ringing" {...props}></Icon>
