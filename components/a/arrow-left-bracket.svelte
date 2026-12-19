<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/az3f00-zb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="az3f00-zb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-left-bracket" {...props}></Icon>
