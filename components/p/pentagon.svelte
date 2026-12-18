<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hd6v6gbpg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hd6v6gbpg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:pentagon" {...props}></Icon>
