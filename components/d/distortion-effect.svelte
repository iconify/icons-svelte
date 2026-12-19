<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ner4nrl4g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ner4nrl4g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:distortion-effect" {...props}></Icon>
