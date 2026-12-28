<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fkylwvbbw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fkylwvbbw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:square-text-align-bottom-right" {...props}></Icon>
