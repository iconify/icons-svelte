<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q7b4bnbxn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q7b4bnbxn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-radius" {...props}></Icon>
