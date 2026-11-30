<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zd7stclhh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zd7stclhh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-pulsar-logo" {...props}></Icon>
