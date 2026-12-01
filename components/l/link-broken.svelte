<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c3m_itbxa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c3m_itbxa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:link-broken" {...props}></Icon>
