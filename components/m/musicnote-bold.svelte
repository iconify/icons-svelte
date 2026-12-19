<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vrae-rb8p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vrae-rb8p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:musicnote-bold" {...props}></Icon>
