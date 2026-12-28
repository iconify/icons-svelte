<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ylmn7mbhh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ylmn7mbhh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:bank" {...props}></Icon>
