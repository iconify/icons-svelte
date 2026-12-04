<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iff7qybys.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iff7qybys"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:prusa-core-plus-indx" {...props}></Icon>
