<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hhvgnab-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hhvgnab-l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:search-sparkles" {...props}></Icon>
