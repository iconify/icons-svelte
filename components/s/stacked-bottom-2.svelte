<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a2utwh3ee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a2utwh3ee"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stacked-bottom-2" {...props}></Icon>
