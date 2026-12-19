<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ic4m_0bbe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ic4m_0bbe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-user-minus" {...props}></Icon>
