<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mox8bmbgp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mox8bmbgp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-actual-size" {...props}></Icon>
