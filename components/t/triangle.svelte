<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/osw9-rb-q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="osw9-rb-q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:triangle" {...props}></Icon>
