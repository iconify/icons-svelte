<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ljcv30dal.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ljcv30dal"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:triangle-right" {...props}></Icon>
