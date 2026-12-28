<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/anor4ibag.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="anor4ibag"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:square-list" {...props}></Icon>
