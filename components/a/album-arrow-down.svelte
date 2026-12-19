<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/afgvl0bdb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="afgvl0bdb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:album-arrow-down" {...props}></Icon>
