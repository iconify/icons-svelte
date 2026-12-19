<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g1gqjjbgm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g1gqjjbgm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-q" {...props}></Icon>
