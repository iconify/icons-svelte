<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wt-u5bcou.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wt-u5bcou"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:log-in-right" {...props}></Icon>
