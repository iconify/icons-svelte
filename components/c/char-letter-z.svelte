<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s2yw40q2y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s2yw40q2y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-z" {...props}></Icon>
