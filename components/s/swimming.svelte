<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ui2mv8bse.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ui2mv8bse"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:swimming" {...props}></Icon>
