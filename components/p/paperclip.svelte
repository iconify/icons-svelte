<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/va7tdacks.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="va7tdacks"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:paperclip" {...props}></Icon>
