<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q5gsy5taj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q5gsy5taj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:album-arrow-up" {...props}></Icon>
