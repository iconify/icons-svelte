<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q-3o10bix.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q-3o10bix"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flex-direction-row" {...props}></Icon>
