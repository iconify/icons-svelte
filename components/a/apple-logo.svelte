<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eeyhaqbzt.css';
import '../../css/r/rraxoyb0x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eeyhaqbzt"/><path class="rraxoyb0x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:apple-logo" {...props}></Icon>
