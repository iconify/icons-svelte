<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ttdud0bxg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ttdud0bxg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:selection-all" {...props}></Icon>
