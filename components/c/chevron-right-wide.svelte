<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fay3v002u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fay3v002u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:chevron-right-wide" {...props}></Icon>
