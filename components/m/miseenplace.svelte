<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/id46lvhmz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="id46lvhmz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:miseenplace" {...props}></Icon>
