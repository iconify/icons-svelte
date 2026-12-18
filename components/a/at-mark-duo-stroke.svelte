<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v5n19acaz.css';
import '../../css/m/m_a-rrwii.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v5n19acaz"/><path class="m_a-rrwii"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:at-mark-duo-stroke" {...props}></Icon>
