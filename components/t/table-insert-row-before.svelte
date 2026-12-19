<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hrptffm7j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hrptffm7j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-insert-row-before" {...props}></Icon>
