<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sg-s4ecau.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sg-s4ecau"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bowl-food" {...props}></Icon>
