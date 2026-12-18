<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w84x6zbgd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w84x6zbgd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:double-chevron-up-down" {...props}></Icon>
