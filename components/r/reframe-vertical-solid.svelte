<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iglkqy8mm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iglkqy8mm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:reframe-vertical-solid" {...props}></Icon>
