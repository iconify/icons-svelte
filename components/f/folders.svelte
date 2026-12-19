<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hab2fsbtv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hab2fsbtv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folders" {...props}></Icon>
