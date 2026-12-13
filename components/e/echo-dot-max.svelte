<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/whlizj27x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="whlizj27x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:echo-dot-max" {...props}></Icon>
