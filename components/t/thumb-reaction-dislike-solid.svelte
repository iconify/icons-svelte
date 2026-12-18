<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bpsahdc2t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bpsahdc2t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:thumb-reaction-dislike-solid" {...props}></Icon>
