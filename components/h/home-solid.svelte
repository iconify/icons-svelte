<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wn38bs0lb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wn38bs0lb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:home-solid" {...props}></Icon>
