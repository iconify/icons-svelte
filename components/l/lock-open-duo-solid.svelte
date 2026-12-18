<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_k_k1hsl.css';
import '../../css/g/gpd69u29d.css';
import '../../css/l/l0_l3zgig.css';
import '../../css/q/qf9gt9bmr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o_k_k1hsl"/><path clip-rule="evenodd" class="gpd69u29d"/><path class="l0_l3zgig"/><path class="qf9gt9bmr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:lock-open-duo-solid" {...props}></Icon>
