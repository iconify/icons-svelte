<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wf4mu80mz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wf4mu80mz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:pray" {...props}></Icon>
