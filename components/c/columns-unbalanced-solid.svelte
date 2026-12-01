<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/io-ykif1q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="io-ykif1q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:columns-unbalanced-solid" {...props}></Icon>
