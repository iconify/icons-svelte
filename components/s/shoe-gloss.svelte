<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qedyv2brh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qedyv2brh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:shoe-gloss" {...props}></Icon>
