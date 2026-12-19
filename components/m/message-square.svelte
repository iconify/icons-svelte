<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eapb0gbra.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eapb0gbra"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square" {...props}></Icon>
