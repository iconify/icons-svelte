<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o0id90bjd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o0id90bjd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-up-left-l" {...props}></Icon>
