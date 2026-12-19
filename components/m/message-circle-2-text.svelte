<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uqaulybup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uqaulybup"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-2-text" {...props}></Icon>
