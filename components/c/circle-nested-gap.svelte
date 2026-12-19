<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x0321aczb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x0321aczb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-nested-gap" {...props}></Icon>
