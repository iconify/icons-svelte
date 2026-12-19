<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hi8-bubrv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hi8-bubrv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dot-arrow-down-right" {...props}></Icon>
