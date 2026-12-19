<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kcq-afxnp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kcq-afxnp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-plus-corner" {...props}></Icon>
