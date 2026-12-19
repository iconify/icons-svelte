<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tw1a9wf0z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tw1a9wf0z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sort-arrow-up-9-0" {...props}></Icon>
