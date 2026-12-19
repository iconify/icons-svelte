<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g6uys1ria.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g6uys1ria"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-more" {...props}></Icon>
