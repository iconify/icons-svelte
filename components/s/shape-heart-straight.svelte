<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n_y8fza5d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n_y8fza5d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-heart-straight" {...props}></Icon>
