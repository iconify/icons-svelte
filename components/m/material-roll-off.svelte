<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wp42eqiwv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wp42eqiwv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:material-roll-off" {...props}></Icon>
