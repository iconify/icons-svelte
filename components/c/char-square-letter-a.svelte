<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nom6dobeo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nom6dobeo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-a" {...props}></Icon>
