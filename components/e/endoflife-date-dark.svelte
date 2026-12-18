<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ls-elcb6p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ls-elcb6p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:endoflife-date-dark" {...props}></Icon>
