<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ahrt24bgx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ahrt24bgx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:phone" {...props}></Icon>
