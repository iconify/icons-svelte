<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hj6-5m_wo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="hj6-5m_wo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:squash-ball" {...props}></Icon>
