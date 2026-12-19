<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ud53zfe7s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ud53zfe7s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-long-rectangle" {...props}></Icon>
