<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iiw5l9-3y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iiw5l9-3y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-s" {...props}></Icon>
