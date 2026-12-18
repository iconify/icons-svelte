<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pt5m-8bgg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pt5m-8bgg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:double-chevron-left" {...props}></Icon>
