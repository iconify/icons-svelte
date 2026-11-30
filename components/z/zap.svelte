<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jiu8qmf6a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jiu8qmf6a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:zap" {...props}></Icon>
