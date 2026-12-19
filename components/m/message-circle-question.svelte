<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pm04srhtz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pm04srhtz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-question" {...props}></Icon>
