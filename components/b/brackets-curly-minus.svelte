<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u5m1r3tbm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u5m1r3tbm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brackets-curly-minus" {...props}></Icon>
