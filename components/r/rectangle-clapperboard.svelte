<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zo9ir1byl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zo9ir1byl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-clapperboard" {...props}></Icon>
