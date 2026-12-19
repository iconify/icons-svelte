<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ak-h5tq7f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ak-h5tq7f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-up-down-simple" {...props}></Icon>
