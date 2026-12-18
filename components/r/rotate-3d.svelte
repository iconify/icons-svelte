<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/spbf49b5l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="spbf49b5l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:rotate-3d" {...props}></Icon>
