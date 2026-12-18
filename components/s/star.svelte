<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dlzjn1b7p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dlzjn1b7p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:star" {...props}></Icon>
