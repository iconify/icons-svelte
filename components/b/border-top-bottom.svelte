<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ftjx-rf5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ftjx-rf5r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-top-bottom" {...props}></Icon>
